---
name: self-evolution
description: >-
  PDCA-based self-improvement lifecycle for the AI OS. Proposes, applies, verifies,
  and rolls back system evolutions. Manages skill creation, command updates, and
  workflow optimizations within the boundaries defined by evolution_policy.md.
---

# Self-Evolution Engine

## Overview

The evolution skill is the meta-skill — it enables the AI OS to improve itself.
Every self-modification flows through this skill, ensuring changes are proposed,
reviewed, verified, and logged according to the PDCA cycle.

## Dependencies

- `core.observability.sk` — Required for decision logging and audit trail

## Commands

### EVOLVE_PROPOSE

Propose a system evolution.

```
> OS_COMMAND EVOLVE_PROPOSE --type=<type> --target=<target> --description=<desc>
```

**Types:** `skill_create`, `skill_update`, `command_create`, `command_update`, `workflow_optimization`, `memory_update`

An evolution changes the framework's own behaviour: a skill, command, alias, workflow, rule
or a procedural memory file. Not an evolution, no EP: task notes, `decisions.jsonl` lines,
session summaries, promotions via `TASK_CLOSE`/`MEMORY_CONSOLIDATE`, lessons the user
approved through `LEARN_REFLECT` (logged in `decisions.jsonl`), the project's own code,
and typo or formatting fixes that change no instruction.

**Procedure:**
1. Generate a unique evolution ID: `EP-{sequential_number}`
2. Validate the proposal:
   - Is the target in user space? (Kernel space → reject immediately)
   - Is `security.sk` being modified? (→ flag as requiring human approval)
   - Does the change violate any rules? (→ cross-reference `ultimate_rules.md`)
3. Assess risk level:
   - `low`: Memory updates, alias additions, non-critical workflow changes
   - `medium`: New skills, command updates, workflow structural changes
   - `high`: Security-adjacent changes, changes affecting multiple skills
4. Write proposal to `progress.md`:
   ```markdown
   ## Evolution Proposal: EP-{n}
   - **Date**: {timestamp}
   - **Type**: {type}
   - **Target**: {target}
   - **What**: {description}
   - **Why**: {rationale}
   - **Risk**: {level}
   - **Rollback Plan**: {how to undo}
   - **Rules Check**: {confirmed no violations}
   - **Status**: PROPOSED
   ```
5. If low-risk and non-security → proceed to EVOLVE_APPLY automatically
6. If medium/high-risk → present to user and wait for approval

---

### EVOLVE_APPLY

Apply an approved evolution.

```
> OS_COMMAND EVOLVE_APPLY --id=<EP-n>
```

**Procedure:**
1. Look up proposal by ID in `progress.md`: search for `## Evolution Proposal: EP-{n}` and
   read only that section, never the whole file (EP-100). Not found → search
   `progress.archive.md` the same way.
2. Verify status is PROPOSED or explicitly approved by user
3. **Preserve**: confirm the affected files are committed (`git status` clean for them).
   Git is the rollback copy; don't write backup files beside them.
4. **Apply**: Execute the evolution:
   - For `skill_create`: Create new `.sk/` directory with SKILL.md, update `registry/index.json`
   - For `skill_update`: Modify the target SKILL.md
   - For `command_create`/`command_update`: Update `commands/index.json` (an alias:
     `commands/aliases.json`)
   - For `workflow_optimization`: Update `memory/procedural/workflows.json`
   - For `memory_update`: Update target memory file
5. **Verify**: Run integrity check:
   - All affected files parse correctly
   - `registry/index.json` is consistent with disk
   - No rules are violated
   - If a skill was modified: re-read the changed section and confirm each command it names
     exists in `commands/index.json`. Don't execute the skill's commands to test it
6. **If verification passes**:
   - Update proposal status to APPLIED
   - Log in `decisions.jsonl`
   - If the evolution was structural or architectural, update `memory/semantic/project_knowledge.md` to reflect the new system behavior
   - Increment `manifest.json.evolution_history.total_evolutions`
   - Update `manifest.json.evolution_history.last_evolution`
   - **Commit and push**: in this repo (MaiKS's own dev repo), finish by running `RELEASE`
     — the documented commit/push gate. In an installed project, follow the project's own
     VCS conventions; `RELEASE` is not shipped to installs.
7. **If verification fails**:
   - Restore preserved files
   - Update proposal status to ROLLED_BACK
   - Log failure in `decisions.jsonl`
   - Report to user

---

### EVOLVE_ROLLBACK

Revert a previously applied evolution.

```
> OS_COMMAND EVOLVE_ROLLBACK --id=<EP-n>
```

**Procedure:**
1. Look up evolution by ID — must have status APPLIED
2. Restore the pre-evolution state: `git revert` the EP's commit, or
   `git checkout <commit-before> -- <files>` when other work shares the commit
3. Run integrity check
4. Update status to ROLLED_BACK. If applying it raised `total_evolutions`, lower it by one
   and set `last_evolution` to the newest EP still APPLIED
5. Log rollback in `decisions.jsonl`
6. Report result

---

### EVOLVE_STATUS

Show evolution history and pending proposals.

```
> OS_COMMAND EVOLVE_STATUS [--filter=proposed|applied|rolled_back|all]
```

**Procedure:**
1. Search `progress.md` for `**Status**:` lines and their EP headings; read only the
   sections the filter selects, never the whole file (EP-100)
2. Read the last 20 entries of `decisions.jsonl` for evolution history, not the whole file
3. Display summary table: ID, Date, Type, Target, Status, Risk
4. Show statistics: total evolutions, success rate, last evolution

---

### EVOLVE_DIFF

Show the diff of a specific evolution.

```
> OS_COMMAND EVOLVE_DIFF --id=<EP-n>
```

**Procedure:**
1. Look up evolution by ID: search `progress.md` for its heading and read only that section
   (as `EVOLVE_APPLY` step 1)
2. Its commit is known: show `git show --stat` and the diff of that commit
3. No commit found: show the first 40 lines of each target file and its path, labeled as
   current state, not a diff

---

### EVOLVE_BENCHMARK

Compare this framework against leading AI agent frameworks/practices; write genuine
capability gaps as new PROPOSED evolutions. On-demand only — invoked explicitly, never
run as part of `BOOT.md` §2. A boot-time competitive-research step would break the
"cheap by design" boot path every other step in §2 follows; this command exists precisely
so that cost is paid only when asked for.

```
> OS_COMMAND EVOLVE_BENCHMARK [--focus=<area>]
```

**Procedure:**
1. Read this framework's actual current state fresh — `registry/index.json`,
   `commands/index.json`, `rules/ultimate_rules.md`, `BOOT.md` — don't rely on
   recollection of a past read (R21).
2. Research comparison frameworks/practices: at most 3 frameworks, or the `--focus` area
   only. `WebSearch`/`WebFetch` available → use them, at most 5 searches and 5 page fetches
   in all, prefer sources with visible dates. Not available → rely on internal knowledge only, and
   label every finding as knowledge-cutoff-bounded, not verified current state — never
   present it as fact (R21).
3. Filter to genuine gaps:
   - Capability exists elsewhere, doesn't exist here.
   - Not a deliberate tradeoff this framework already reasoned through — check
     `progress.md`'s past EPs first, and `progress.archive.md` (keyword search, then read
     the hits, EP-100); a gap already considered and rejected isn't
     re-proposed without new information (R8, e.g. don't re-propose "always show
     chain-of-thought" against `BOOT.md` §11's host-gated reasoning decision).
4. The 5 strongest surviving gaps → a new `EP-{n}` each in `progress.md` using
   `EVOLVE_PROPOSE`'s template, Status `PROPOSED`; list the rest in the report. Never auto-apply regardless of assessed risk level — an
   externally-sourced proposal always waits for explicit review, unlike an
   internally-verified low-risk change.
5. Report to the user: what was checked, what gaps were found (with confidence label per
   finding), what was excluded as already-considered.
6. Counts toward the standard 5-evolutions-per-conversation rate limit like any other
   batch of proposals.

---

### EVOLVE_HARNESS

**Project-only** — like `EVOLVE_BENCHMARK`, stripped from installs (`INSTALL_PROMPT.md`
Step 4) and never merged in on upgrade; `tools/harness/` exists only in this repo. Where
`EVOLVE_BENCHMARK` reads other frameworks, this measures our own: real agent runs on a probe
task, improver sessions that edit copies of the framework from those runs, a run of each
copy, then the grades (EP-114; method from google-research/harness2, Apache-2.0, commit
`6868817`, see `tools/harness/README.md`).

```
> OS_COMMAND EVOLVE_HARNESS --task=<id> [--k=1] [--mode=seq|par]
```

**Procedure:**
1. **Task.** No `--task` → list the ids in `tools/harness/tasks.json` and ask. Python as
   the genome's environment facts say (`loop.py` needs it and `git`).
2. **Cost gate.** Run `python tools/harness/loop.py run --tag <new tag> --task <id> --k <k>
   --mode <mode>` WITHOUT `--yes`: it spends nothing and prints the run count and worst
   case. Show both to the user and wait for an explicit go-ahead — a routing match is not
   one. Each paid run costs real money.
3. **Run** the same line with `--yes`, in the background (often 30–60 min at k=1). The
   same tag resumes where it stopped, unless the framework itself changed meanwhile.
4. **Read** the `report:` path it prints (`tools/harness/runs/<tag>/loop/<task>/<mode>-k<k>/
   report.json`): base vs finals passed, the
   chosen copy's changed files and kernel files, always-on size, and the library entry.
   One run per harness is weak evidence — report it as a lead, not a result.
5. **Propose.** The chosen copy changed files AND passed where a base run failed → one new
   `EP-{n}` in `progress.md` (`EVOLVE_PROPOSE` template), Status `PROPOSED`. Evidence: the
   report path, base/final pass counts, the diff (`tools/harness/library/<task>/<tag>-<mode>
   -k<k>/changes.diff` when a lesson was filed, else `harnesses/<chosen>` against
   `harnesses/base` beside the report), the lesson if one was filed. Source (R27): this
   command, its tag, and harness2's method. Never apply it here: review it like any other
   proposal; kernel files in it need the R3 phrase. Otherwise → report only, no EP; the
   library entry, if any, is the record.
6. Counts toward the 5-evolutions-per-conversation rate limit like any other proposal.

---

### RELEASE

**Project-only** — specific to MaiKS's own dev repo, like `EVOLVE_BENCHMARK`. Its
registrations are stripped from fresh installs (`INSTALL_PROMPT.md` Step 4) and never
merged in on upgrade (`UPDATE_PROMPT.md` Step 3); an installed project commits its own
evolutions per its own VCS conventions, not this procedure. The commit/push gate for an
applied evolution in this repo — the documented tail of `EVOLVE_APPLY` step 6.

```
> OS_COMMAND RELEASE
```

**Procedure:**
1. **Scope.** Identify the evolution(s) APPLIED since the last push: `git log origin/main..HEAD`
   plus `progress.md` entries whose Status is `APPLIED` and whose files aren't yet in a
   pushed commit. Confirm the working tree contains only those EPs' intended files — a
   stray unrelated change → stop, surface it, don't sweep it into the release commit.
2. **CHECK sweep**, once (the checks below; no skill dry-test here):
   - every touched JSON parses;
   - `registry/index.json` ↔ `commands/index.json` consistent — the same skill's command
     list matches on both sides;
   - each EP's `progress.md` Status is `APPLIED` (not `PROPOSED`/`ROLLED_BACK`);
   - a `type: "evolution"` `decisions.jsonl` entry exists for each EP;
   - if an EP changed `.ai-os/` behaviour that `UPDATE_PROMPT.md` propagates, a
     `MIGRATIONS.md` section covers it (the newer-than-or-equal walk, EP-62);
   - `python -B -m unittest discover -s tests` passes — this includes the context-footprint
     ceilings (EP-92). A ceiling failure means always-loaded text grew: trim it, or raise
     the ceiling in the same commit with the reason in the message. Never raise it silently;
   - `manifest.json.evolution_history.last_evolution` = the newest EP being released;
     `total_evolutions` incremented once per APPLIED EP that touched `.ai-os/` payload —
     an installer-doc-only or `README.md`-only EP consumes an EP-ID without bumping the
     counter (EP-45/47/62 precedent);
   - the skill pack (EP-121): the single-skill edition is generated from `.ai-os/` by
     `tools/pack/build_skill.py`, so most evolutions reach it on rebuild with no edit. An
     EP that changed `BOOT.md` §2 or §10, a host hook, or the kernel-space path list →
     update `tools/pack/SKILL.head.md` to match (it stands in for those parts), then
     `python tests/test_skill_pack.py --record`. The test suite fails until this is done.
3. **Version.** One bump per `PUBLISH`, not per EP (EP-104). Releasing without publishing →
   leave it. About to publish → one bump for everything since the last publish, at the
   highest level that applies:
   - patch: fixes and wording only;
   - minor: a new rule, skill, command or behaviour;
   - major: an existing install would break or need manual work.

   Change `manifest.json.ai_os_version`, both version strings in `BOOT.md` (kernel space:
   ask the user for the R3 phrase), the README footer, and give the version its own
   `MIGRATIONS.md` section. No new `(cont'd)` sections.
4. **Gate.** R9 clean-tree-before-self-modification (already satisfied if step 1 passed);
   R20 — never `--force`, hard-reset, or discard uncommitted work without explicit
   confirmation; `evolution_policy.md`'s 5-evolutions-per-conversation soft cap — if this
   release covers the 6th+ applied EP this conversation, pause and summarise first.
5. **Commit** — one commit per EP, message:
   `<type>(<scope>): <summary> (EP-NN)` where `<type>` matches the EP's Type
   (`feat`/`fix`/`docs`/`chore`/`refactor`), a brief what-and-why body, and the
   `Co-Authored-By:` trailer **the harness specifies for the current session** — the model
   name in it varies by session, never hardcode one.
6. **Push** — `git push origin main`. This repo commits straight to `main`, no PR (its
   `progress.md`/`decisions.jsonl` are its changelog). Report the pushed SHA(s).

Does **not** touch semantic memory — promotion stays with `TASK_CLOSE`/`MEMORY_CONSOLIDATE`.

---

### PUBLISH

**Project-only** — specific to MaiKS's own private dev repo, like `RELEASE`/
`EVOLVE_BENCHMARK`. Its registrations are stripped from fresh installs
(`INSTALL_PROMPT.md` Step 4) and never merged in on upgrade (`UPDATE_PROMPT.md` Step 3) —
same treatment as those two. Ships this repo's current `.ai-os/` + `.ai-os-installer/` to
the separate public distribution repo (`ai-os`), stripped of this repo's own dev history
via `INSTALL_PROMPT.md` Step 4's existing rules, reused rather than duplicated.

```
> OS_COMMAND PUBLISH
```

**Procedure:**
1. **Precondition.** Only run after the change(s) being shipped are already committed in
   this (private) repo via `RELEASE`. `PUBLISH` ships the current committed state — it
   does not commit new work here, and does not touch this repo's own git history.
   Checked once step 4 is done: the payload differs from the public repo's `main` but
   `ai_os_version` is the same → stop and do `RELEASE` step 3 first (EP-104).
2. **Fresh clone.** Clone the public `ai-os` repo into a scratch temp directory. Always
   start from a fresh clone — no persistent local copy to keep in sync or accidentally
   hand-edit between runs.
3. **Copy.** Copy this repo's current `.ai-os/`, `.ai-os-installer/`, `README.md`,
   `LICENSE`, `THIRD_PARTY_NOTICES.md`, and `docs/` into the scratch clone, overwriting
   whatever was there before.
4. **Strip.** Apply `INSTALL_PROMPT.md` Step 4 items 1–14 verbatim to the copied
   `.ai-os/` — the exact rules a fresh install already applies (dev-history reset,
   project-only command/playbook/workflow purge). Don't restate those rules here; read
   and apply the file directly so the two can't drift apart.
5. **Commit & push.** Commit in the scratch clone — message names the version/EP range
   being shipped — and push to the public repo's `main`. No PR; mirrors `RELEASE`'s own
   straight-to-`main` convention.
6. **Pack and release** (EP-121). Run
   `python tools/pack/pack_release.py <scratch clone> --out <scratch folder>`. It writes
   two zips from the pushed commit: `aios-<version>.zip` (the full install package) and
   `aios-skill-<version>.zip` (the single-skill edition, for hosts that load a `SKILL.md`
   folder, local-model hosts included; built from the stripped `.ai-os/`, so project-only
   commands are not in it). Create a GitHub Release `v<version>` on the public repo at the
   pushed commit, with both zips attached and that version's `MIGRATIONS.md` section as
   the notes. A release with that tag already exists → stop and report; never replace a
   published release's files.
7. **Report** the public repo's URL, the pushed commit SHA and the release URL back to
   the user.

Does not bump `manifest.json.ai_os_version` itself — that's `RELEASE` step 3's call,
already made before `PUBLISH` runs.

---

## Stack Drift & Gap Resolution Protocol

When a `stack-drift` event is flagged during Boot Phase 3:
1. **Analyze Gaps**: Compare new technologies in the `tech_stack` with current capabilities in `registry/index.json` and `commands/index.json`.
2. **Draft Proposal**:
   - If a new language is added: propose adapting or adding testing and formatting commands.
   - If a new framework is added: propose scaffold templates or playbooks.
3. **Execute EPs**: at boot, only report the drift in one line and offer the proposal. On
   acceptance, at most one EP per new language or framework, through `EVOLVE_PROPOSE`'s
   normal risk gate (new skills and command changes wait for approval), at any archetype.
4. **Log Results**: Log the gap and resolution in `decisions.jsonl` and update `progress.md`.

## Rate Limiting

Per `evolution_policy.md`:
- Maximum **5 evolutions per session** without explicit user acknowledgment
- Track evolution count in session state
- After limit: pause and summarize all changes, wait for user to continue

## Common Mistakes

1. **Evolving without proposing** — Always create a proposal first, even for small changes.
2. **Not preserving state** — Always save the pre-evolution state for rollback capability.
3. **Batch evolving** — Apply evolutions one at a time. Verify each before the next.

---
name: dev-loop
description: >-
  Implementation with independent peer review. Dispatches a separate reviewer
  when the host genuinely supports spawning subagents; falls back to a
  structured same-agent self-review, honestly labeled, when it doesn't.
  Never claims independent review happened on a host that can't do it.
---

# Dev Loop — Implementation with Peer Review

## Overview

A single agent that both writes code and assesses its own work has a structural blind
spot: it's grading its own reasoning. This skill adds a second, independent check —
*where the host genuinely supports it*.

The check is not conformance-only. Alongside correctness, conventions, security, and test
coverage, the Review Pass applies an **ownership-fit** lens: would the owner of this repo
merge this diff as-is, or is it in the wrong place / at the wrong abstraction / under-designed
even though it works? That is distinct from `core.simplicity.sk`, which is scoped to
over-engineering only.

**Realism constraint (read this before invoking):** spawning an independent subagent is a
host tool capability, not something every agentic AI can do — some hosts (Claude Code's
`Agent`/`Task` tool, or an equivalent) support it, many don't. This skill checks for that
capability at the start of every invocation and takes an honestly-labeled fallback path
when it's absent. It never claims a second, independent agent reviewed the work unless one
actually did — that would be exactly the kind of overclaim `core.self-healing.sk`'s
Response Credibility Protocol exists to catch.

## Dependencies

- `core.security.sk` — security review is part of what any review pass checks
- `core.self-healing.sk` — Verification-Before-Completion Protocol gates the final report
- `core.observability.sk` — logging which path was used and why
- `core.planning.sk` (optional) — consumes a `PLAN_WRITE` plan as the task spec when one
  exists for the current work
- `core.simplicity.sk`, `core.ux.sk` (optional) — `REVIEW` runs their review commands as
  lenses; a lens whose skill is not installed is skipped

## Commands

### DEV_IMPLEMENT_REVIEWED

Implement a task with a review pass — independent when possible, self-review when not.
Not for a typo, doc or config-value change: make it directly.

```
> OS_COMMAND DEV_IMPLEMENT_REVIEWED --task="<description>"
```

**Procedure:**

1. **Capability check.** Does the current host expose a genuine subagent-dispatch tool
   (e.g. an `Agent`/`Task`-style tool actually present in this session's tool list)? This
   is a real introspection check — confirm the tool is actually available this session,
   don't assume based on host name alone. Available → Path A. Not available, or the user or
   host disallows subagents → Path B.

2. **Path A — two-stage subagent review** (host supports subagent dispatch):
   a. Dispatch an implementer subagent with the task description, the approved plan from
      `PLAN_WRITE` if one exists for this task, and relevant conventions from
      `memory/semantic/knowledge/conventions_patterns.md`.

      **A subagent does not inherit this session's boot state.** A subagent spawned without
      governance context is an ungoverned writer: no R1 pre-mutation security review, no R21
      claim verification, no `AIOS-DEBT:` marker convention, no decision logging — and its
      output arrives here looking exactly like governed work. Every dispatch prompt therefore
      carries, inline: the Rules Digest (BOOT.md §3), the decision-log schema (§9), and the
      conventions above. Cost is real (repeated per dispatch) and is the price of the check
      being worth anything.

      On Claude Code two things can replace the inline copy (EP-105): a `CLAUDE.md` that
      imports `@.ai-os/BOOT.md`, which reaches every subagent type except Explore, Plan and
      those set to skip it, and a `SubagentStart` hook that sends the Rules Digest only.
      **Verify before relying on either** — both live in the user's own files. The import is
      there and the agent type loads `CLAUDE.md` → pass only the conventions. Anything else →
      carry the context inline. Never assume the hook fired.
   b. Once implementation returns, run the **Review Pass** (below) with the implementer's
      diff / changed files and the original task description as the spec. It is already on
      Path A's independent branch — a second, independent reviewer subagent.

3. **Path B — same-agent structured fallback** (no subagent capability):
   a. Implement the task normally.
   b. Run the **Review Pass** (below) against the diff you just produced. With no subagent
      tool it takes the fallback branch — an explicitly-labeled cold self-review.

4. Either path ends with `core.self-healing.sk`'s Verification-Before-Completion Protocol
   before reporting the task done.
5. Log which path was used and why in `memory/episodic/decisions.jsonl`.

---

### REVIEW

Review a change through every lens that applies to it, in one command. Callable on any diff,
file or path, whether or not the code came through `DEV_IMPLEMENT_REVIEWED` or a plan.

```
> OS_COMMAND REVIEW [--target=<diff|branch|files>]
```

A request that names one lens ("review this for over-engineering", "check this form's
accessibility", "audit the docs") is that lens's own command, not this one.

**Procedure:**

1. **Resolve the target** — default `git diff` against the merge base of the current branch;
   on the default branch with nothing ahead of it, the uncommitted changes. The user named a
   file or path → that. Nothing to review → say so and stop.
   A pull request → its diff against its own base branch; that base is "the base code"
   below. Several pull requests → steps 2-8 once per pull request.
2. **Find the spec.** In order: what the user said the change is for, an approved plan or
   story covering it, the task file's notes, the commit messages in the target. Name the one
   used in the report. None found → say so; the correctness check then covers internal
   consistency only (the code against its own names, comments and tests), and
   "unrequested work" is not reported.
   A pull request's description, or a fix commit's message, counts here as the stated
   intent: what the author says the change is for. Its account of the cause is a claim
   that step 3 checks, not part of the spec.
3. **Problem and right fix** — only when the target is a pull request or a bug fix (the
   spec or the commits say the change fixes a failure); otherwise skip it and say so in
   the report. The orchestrator does this itself, before any lens:
   a. **Problem, from the base code.** Trace the failure in the code as it was before the
      change and state it in your own words with `file:line`. Label each cause `CONFIRMED`
      (the lines read show it happens) or `PLAUSIBLE` (it fits the code; name what only a
      run can show). `CONFIRMED` is a reading claim, not R24's High, which needs the
      failure reproduced (`core.self-healing.sk`, Reproduce-First Diagnosis Loop phase 1):
      list that run as verification owed. A pull request that adds behaviour instead of
      fixing it: the problem is what the base code lacks and where it would attach.
   b. **Right fix, before judging the diff.** The smallest change that removes that cause
      (`core.simplicity.sk`, Simplicity Ladder), and its precedent: search the codebase
      for how the same kind of case is already handled and cite it, or say none was
      found. Check the fix against the cases the surrounding code handles on purpose; a
      general rule that breaks one of them is not the right fix.
   c. **Part-by-part verdict.** Split the diff into parts (per commit, else per file or
      group of hunks). Each part against (b): `keep` / `change` / `drop`, with the
      reason: needed, wrong direction, or not asked for.
   d. **Someone else's pull request** — also check that its base branch is the one new
      work should target, and whether a maintainer can push to its branch (the host's
      pull request data, e.g. `gh pr view --json baseRefName,maintainerCanModify`). No
      tool for it → report "not checked".
4. **Select the lenses.** A lens whose skill is not installed is skipped.

   | Lens | Runs when | Procedure |
   |---|---|---|
   | General | always | the **Review Pass** (below) |
   | Over-engineering | always | `core.simplicity.sk` `SIMPLIFY_REVIEW` |
   | UI | the target contains UI code | `core.ux.sk` `UX_REVIEW` |
   | Credibility | the target contains documentation, or changes a command, path, name or count that documentation states (search the docs for the changed names) | `core.self-healing.sk` `REVIEW_CREDIBILITY` step 2's check table, on those documents only |

   The credibility lens is not the full audit: it does not read every file in scope and
   never takes `--fix`. `REVIEW_CREDIBILITY` stays the command for that.
5. **Run each selected lens** by its own procedure, with its own output line, tags and
   closing line. A lens's "stop" ends that lens only; go on to the next. Each keeps its scope rule: a lens does not report another lens's findings.
   The lenses are steps of this command, so they emit no banner of their own.
6. **Report** one section per lens, in the table's order, findings as each lens emitted
   them. Do not merge, rank or de-duplicate across lenses. Then one line per lens that did
   not run, with the reason (`UI: no UI code in the target`). State the Review Pass branch
   taken (`independent reviewer` / `self-review fallback`).
   When step 3 ran, the report opens with it, per pull request, ahead of every lens
   section: **Problem** (2-3 lines), **Right fix**, **What the change does against it**
   (step 3c), **Decision** (merge as is / merge after the listed changes / do not merge,
   with the changes it needs and the verification still owed). Someone else's pull
   request → end with one question: fix on their branch (local commits first) or post
   the findings.
7. Report only. Apply nothing; the user decides what to act on. Step 6's closing question
   is asked, not acted on.
8. Log in `memory/episodic/decisions.jsonl`: the target, the lenses run, the Review Pass
   branch.

**Cost:** two passes at minimum, four at most, plus one read pass of the base code by the
orchestrator for each pull request or bug fix (step 3). For one concern, use that lens's
command.

---

### Review Pass

The second-opinion half of `DEV_IMPLEMENT_REVIEWED`, factored out so a skill that has
**already done its own implementation** can get the review without the implementer
dispatch. `core.planning.sk`'s `PLAN_EXECUTE` invokes this directly — once per flat plan
at completion, once per epic story at the story-done gate (EP-67). `DEV_IMPLEMENT_REVIEWED`
steps 2b / 3b are this same procedure, and `REVIEW` runs it as its general lens (EP-111).

Not a standalone `OS_COMMAND` — no independent invocation, always a step of a calling
command, so it emits no `▸ AI-OS` banner of its own (the caller already announced). The
caller emits one plain line naming the branch taken (`independent reviewer` /
`self-review fallback`) so the check is visible.

**Inputs:** the diff / changed file set, and the task spec — a plan's `## Context` +
`## Steps`, a story's title + `### Acceptance Criteria` + `### Steps`, the original task
description, or under `REVIEW` the spec its step 2 found. **Never** the
implementer's reasoning or self-assessment (feeding the reviewer the implementer's
justification biases it toward agreement instead of independent judgment). Under `REVIEW`
step 3 the same rule covers the author's account of the cause: pass the stated intent
labelled as the author's claim, without the author's explanation of the cause and without
the orchestrator's own step 3 result, and ask the reviewer to find the cause in the base
code itself, with `file:line`. Scope the diff
to this task's files: uncommitted changes that were there before the task are not under
review, and are not committed, stashed or reverted with it.

**Procedure:**
1. **Capability check** — same introspection as `DEV_IMPLEMENT_REVIEWED` step 1: is a
   genuine subagent-dispatch tool actually present this session? Available → step 2. Not →
   step 3. (A caller already on Path B has established there is none; the check just
   confirms it.)
2. **Independent branch** — dispatch one reviewer subagent with the diff + spec only, and
   read access to the repo for the changed files and their direct callers.
   Carry governance context inline (Rules Digest, decision-log schema, conventions) unless
   step 2a's rule lets you leave it out. Ask it to
   check the **Review checklist** (below).
3. **Fallback branch** — re-read the diff cold, as a **separate step** from any writing,
   against the same **Review checklist**. Report it plainly as a same-agent review, never
   worded as if a second agent checked the work.
4. Surface findings to the user as-is, including any disagreement with the implementation
   — do **not** auto-resolve by picking a side, and do **not** treat the pass as a
   completion gate. The caller decides what to act on.
   A root cause a reviewer subagent names is a claim, not a finding (R21): the caller
   opens the cited code before reporting it, and reports it as confirmed or as the
   reviewer's unconfirmed hypothesis. Where the caller's own reading differs, report
   both and what the code shows.
5. Log which branch ran in `decisions.jsonl` (folded into the caller's own logging when it
   already logs a completion entry).

**Review checklist** — both branches (step 2 / step 3) check the same five:
- **Correctness** against the spec, in both directions: every acceptance criterion and plan
  step exists in the code (a ticked box is not evidence, so open the files, not only the
  diff), and anything nobody asked for is a finding (EP-109).
- **Convention adherence** — `memory/semantic/knowledge/conventions_patterns.md` + the
  surrounding code's idiom.
- **Security** — `SECURITY_SCAN_FILE`.
- **Test coverage** — the non-trivial logic has a check that fails if it breaks.
- **Ownership fit** — if you owned this repo, would you merge this diff in review without
  asking for changes? Is the code in the right module, at the right layer, behind the right
  seam, at an abstraction that matches the codebase's grain — not merely working,
  conventional, and secure? "Works but wrong home / wrong shape / under-designed" is a
  finding. This is *not* `core.simplicity.sk`'s scope (over-engineering only) — ownership
  fit also catches too little design, misplacement, and a leaky or mis-levelled seam.

---

## Common Mistakes

1. **Claiming independent review on a host without subagent capability** — the single
   most important failure mode this skill is built to prevent. If Path B ran, say Path B
   ran.
2. **Feeding the reviewer subagent the implementer's own reasoning trace** — biases the
   review toward rubber-stamping instead of judging the diff on its own merits.
3. **Auto-resolving reviewer disagreements** — surface them to the user; don't have the
   orchestrating agent unilaterally decide who was right.
4. **Dispatching a subagent without governance context** — it inherits none of this
   session's boot state (step 2a). Work comes back looking governed while having skipped
   R1, R21, and R13 entirely.
5. **Collapsing ownership fit into `core.simplicity.sk`'s scope** — the two are
   complementary, not the same. Simplicity flags *too much* (dead flexibility, one-caller
   layers, hand-rolled stdlib); ownership fit flags *wrong shape* in either direction —
   under-design, wrong module, wrong layer, an abstraction that fights the codebase's
   grain. A diff can be lean and still be in the wrong place.
6. **Reviewing a fix against its author's account of the problem** — the diff can match
   the description and still be the wrong change. Trace the problem in the base code and
   state the right fix first (`REVIEW` step 3); a cause a subagent names gets the same
   check before it is reported.

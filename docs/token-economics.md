# Token economics

[← Back to the README](../README.md)

**"Won't reading the entire framework on every boot cost a fortune in tokens?"**

It would — so the OS doesn't do that. `BOOT.md` is a small hot core (~4,500 tokens at v2.16.2) that carries a condensed rules digest and *pointers* to the full rules, skill procedures, and command catalog, rather than inlining them. Boot reads six small files — `BOOT.md` and five others: `manifest.json`, `project_genome.json`, your active archetype file (on a fresh install, where the archetype is still `auto`, the archetype index first), a single-entry session-continuity summary, and the currently-open task memory file (`memory/tasks/*.md` — `BOOT.md` §2 step 4 requires one every session, including on `main`) — and stops there. The full text of `rules/*.md`, `registry/*/SKILL.md`, and `commands/index.json` (tens of KB combined) loads only when a specific situation actually calls for it: a rule conflict, a security-sensitive change, or a command being invoked.

Net effect: boot costs roughly **5,500–6,500 tokens** at v2.16.2 (characters ÷ 4; the task file's size is the one variable component), and that figure does not grow with the skills and full rule text, since those live in files that are opt-in by trigger, not opt-out by size. It does grow when `BOOT.md` itself grows, so the number is measured rather than remembered: `python .ai-os/scripts/context_footprint.py` prints the current figures for your project, and the framework's own development tests hold a ceiling on the always-loaded governance text. Provider-side prompt caching, which most hosted models offer, still helps on top of this for the parts that are read repeatedly, but it's a bonus, not the mechanism the design relies on.

**Claude Code loads it differently.** There, `CLAUDE.md` imports `BOOT.md`, so the host itself loads it whole at session start and again after compaction. A `SessionStart`/`SubagentStart` hook adds the rules digest and the task file, at most about 2,400 tokens. Both are paid again for **every dispatched subagent**, because subagents inherit none of the parent's context; Explore and Plan agents skip `CLAUDE.md` and get only the hook's part. The full `rules/ultimate_rules.md` loads on demand, as on every other host. (Up to v2.10.0 the hook tried to inject all of it, about 35,000 characters, and Claude Code cuts hook context at 10,000, so most of it never arrived.) To spend less, narrow the `SubagentStart` matcher in `.claude/settings.json`.

**What loads by itself, per host.** Every host gets the short contract in its bridge file. The rest depends on the host's hooks:

| Host | Session start | Subagents | After compaction |
|---|---|---|---|
| Claude Code | `BOOT.md`, task file | `BOOT.md` and task file; Explore and Plan get the rules digest and task file | Reloaded |
| GitHub Copilot | `BOOT.md`, task file | Rules digest and task file; nothing for the built-in `general-purpose` agent | Not reloaded; contract item 6 asks the agent to re-read |
| Codex (optional add-on) | `BOOT.md`, full rules, task file | Same | Reloaded |
| Cursor, Windsurf, Gemini, others | Contract only; the agent is asked to read `BOOT.md` | Depends on the host | Contract item 6 |

Only the Claude Code row was tested in the real host (compaction excepted). The others follow each host's documentation; the Copilot and Codex commands were run on their own, outside the host.

**Runtime cost control is a different layer.** Everything above is about what this framework itself adds to context. What a session spends *while working* — tool definitions re-sent on every request, turns stuck in a failure loop — is controlled at the host's hook level, which this framework does not implement. [TokenEconomizer](https://github.com/microsoft/TokenEconomizer) (Microsoft Research / UC Berkeley, MIT) does: it prunes tools a repository never uses and has a judged loop guard, and reports 18.4–30.9% lower mean cost on SWE-Bench tasks across five agent–model combinations in its own paper. The two can be installed side by side. What follows was read from its source (commit `a345a9d`, 2026-11-15) and **has not been tested together with this framework**:
- On Claude Code its pruning never removes `Agent`, `Task`, `Skill`, `AskUserQuestion` or `ToolSearch`, so subagent review (`core.dev-loop.sk`) and the native skill pointers are not affected.
- On Codex it can switch off the `collaboration` capability package after enough sessions in which it went unused. That would drop the Review Pass to its same-agent fallback without saying so. Set `toolprune_protect=collaboration` in its config to prevent that (the setting is documented in its `plugin/README.md`).
- Both inject context at session start; the injections add up, they do not replace each other.


## What a session loads, and when

<img src="context-loading.svg?v=2" alt="What a session loads. The host reads a bridge file, which points to BOOT.md. BOOT.md reads five more small files every session, about 5,500 to 6,500 tokens in all. Four larger sources load only when triggered: the full rules on a rule conflict or security decision, a skill's SKILL.md and the command catalog when a command runs, and the first-boot wizard once ever. On Claude Code only, CLAUDE.md imports BOOT.md, and a SessionStart and SubagentStart hook sends the rules digest and the task file, at most about 2,400 tokens, at every session start and every subagent spawn." width="100%">

*The boot read stays the same size as skills and rules are added; on Claude Code, the import and the hook repeat their cost for every subagent.*

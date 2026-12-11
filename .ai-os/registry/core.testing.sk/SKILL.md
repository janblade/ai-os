---
name: testing-validation
description: >-
  Test execution, coverage analysis, AI-assisted test generation, regression
  testing, and test impact analysis. Ensures code quality through comprehensive
  automated testing workflows.
---

# Testing & Validation

## Overview

The testing skill ensures code quality through automated testing. It runs existing
tests, generates new ones, analyzes coverage gaps, and determines which tests are
affected by code changes.

## Commands

### TEST_RUN

Execute test suites with structured output.

```
> OS_COMMAND TEST_RUN [--suite=<name>] [--filter=<pattern>] [--verbose]
```

**Procedure:**
1. Detect test framework from project genome (Jest, pytest, cargo test, go test, etc.).
   Genome empty → read the README's test command, CI config and the test files' imports;
   don't assume pytest because the project is Python.
2. Build the appropriate test command. The genome's `environment_facts` has an entry for
   running tests here → use that form; it was learned by running them
   (`core.infra.sk`, Environment Facts). Otherwise:
   | Framework | Command |
   |---|---|
   | Jest | `npx jest [--testPathPattern=<filter>]` |
   | Vitest | `npx vitest run [--reporter=verbose]` |
   | pytest | `python -m pytest [-k <filter>] [--tb=short]` |
   | unittest | `python -m unittest discover -s tests [-k <filter>]` |
   | cargo test | `cargo test [<filter>]` |
   | go test | `go test ./... [-run <filter>]` |
   | JUnit | `./gradlew test [--tests <filter>]` |
3. Execute and capture output
4. Parse results into structured format: total, passed, failed, skipped, duration. Zero
   tests run is a wrong command, never a pass: fix the invocation and run again, at most
   twice. Still zero → report "no tests found for <command or filter>" and stop.
5. Log test results in `memory/episodic/decisions.jsonl` if failures detected

---

### TEST_COVERAGE

Generate and analyze coverage reports.

```
> OS_COMMAND TEST_COVERAGE [--threshold=<percent>]
```

**Procedure:**
1. Run tests with coverage enabled (framework-specific flags). Coverage tool not installed
   → say so and report only what was measured another way (Python: stdlib `trace`, lines
   only); don't install one unasked
2. Parse coverage output for: line coverage, branch coverage, function coverage
3. List the 10 least-covered files, and the uncovered functions in those only
4. If `--threshold` specified: Compare against threshold, report pass/fail
5. Generate summary: "Coverage: {percent}% — {uncovered_count} files below threshold"

---

### TEST_GENERATE

AI-assisted test generation for uncovered code.

```
> OS_COMMAND TEST_GENERATE --file=<path> [--style=unit|integration]
```

**Procedure:**
1. Read the target source file
2. Load testing patterns from `memory/semantic/patterns.json`; empty → use the nearest
   existing tests as the pattern
3. Pick the untested public functions, at most 5 per run, most-used first
4. Generate a test file following project conventions:
   - Match existing test naming pattern
   - Match existing test structure (describe/it, test classes, etc.)
   - Per function: one happy path, one error case, one boundary case
   - List the functions left out, for a later run
5. Run SECURITY_SCAN_FILE on generated tests
6. Present generated tests to user for review before writing

---

### TEST_REGRESSION

Run regression suite against recent changes.

```
> OS_COMMAND TEST_REGRESSION [--since=<commit|date>]
```

**Procedure:**
1. Identify files changed since the specified point (default: last session)
2. Use TEST_IMPACT to determine affected tests
3. Run only the affected tests
4. Compare against an earlier result from this session, if there is one: new failures =
   regressions. None → report current failures and say there is no baseline; don't check
   out an older commit to make one.
5. Report: "Regression check: {result} — {new_failures} new failures detected"

---

### TEST_IMPACT

Test impact analysis — determine which tests need to run.

```
> OS_COMMAND TEST_IMPACT --changed=<file1,file2,...>
```

**Procedure:**
1. Parse changed files. The whole suite runs in about a minute or less → skip the rest
   and run it all; impact analysis costs more than it saves there.
2. Grep the test directories once for the changed modules' and functions' names
3. Include tests that directly import changed modules (one level; don't follow imports
   further)
4. Include tests in the same directory/package as changed files
5. Include integration tests that name changed endpoints/functions. More than half the
   tests selected → run the whole suite instead
6. Report: "Impact analysis: {count} tests affected by changes to {files}"

---

## Test-Driven Development Discipline

When implementing a new feature or fixing a bug, follow RED → GREEN → REFACTOR rather than
writing the implementation first and backfilling tests afterward:

1. **RED** — Write a test for the behavior that doesn't exist yet. Run it
   (`TEST_RUN --filter=<new_test>`) and confirm it fails *for the expected reason*
   (missing implementation, not a typo or setup error). A test that passes before the
   code exists is testing nothing.
2. **GREEN** — Write the minimum code needed to make the test pass. Resist adding
   unrelated functionality at this step.
3. **REFACTOR** — With the passing test as a safety net, clean up the code just written
   (naming, duplication, structure): one pass, at most 3 edits. Re-run the test after each
   change; it must stay green.

Not every change needs a formal RED phase — trivial edits (typo fixes, config value
changes, doc updates) have no meaningful "failing test" to write first. Apply this to new
behavior and bugfixes, where skipping RED is how regressions get reintroduced silently.

### Anti-Patterns

1. **Test-after, labeled as TDD** — Writing the implementation first, then a test that
   exercises the code path you already know works. This verifies the code does what you
   wrote, not what was actually required — it can't catch "wrote the wrong thing."
2. **Asserting on implementation details** — Testing internal call order, private state, or
   mock-call counts instead of observable behavior/output. Breaks on refactors that don't
   change behavior, which trains people to ignore test failures.
3. **Disabling instead of fixing** — Skip-marking or deleting a failing test to unblock a
   commit, rather than fixing the regression or updating the test if the requirement
   genuinely changed. A silently skipped test is a false "all green."
4. **Tautological assertions** — The expected value is computed the same way the code
   computes it: `expect(add(a, b)).toBe(a + b)`, a snapshot generated by running the code
   and pasted back in, an expected list built by the same loop under test. It passes by
   construction and can't catch a wrong formula. Expected values come from an independent
   source: a literal, a hand-worked example, or the spec/requirement text.
5. **Horizontal slicing** — All the tests first and then all the code, or every layer's
   tests in one batch. RED-GREEN-REFACTOR runs on *one* behavior at a time: one failing
   test, the minimum code to pass it, refactor, then the next test. A batch of red tests
   hides which change turned which one green, and the later ones get bent to fit code
   already written.

### Differential Check

For a rewrite, speed-up or port of existing behaviour (not for a bug fix, where the old
output is wrong): before replacing it, copy the old version into one throwaway script and
compare both on a few hundred small generated inputs plus the edge cases (empty, single
item, duplicates, negatives). Keep inputs small enough that the old version finishes in
seconds. Run it once, fix any difference, then delete the script. A difference is a bug in
one of them; shrink that input before debugging (the Reproduce-First Diagnosis Loop in
`core.self-healing.sk`). The old version is the independent source of expected values that
anti-pattern 4 asks for.

---

## Common Mistakes

1. **Running all tests when only a few files changed** — Use TEST_IMPACT to scope test runs on a slow suite. A suite that runs in about a minute is cheaper to run whole.
2. **Generating tests without reading patterns first** — Generated tests should match project conventions.
3. **Ignoring flaky tests** — If a test passes sometimes, it's not a passing test. Investigate.

---
name: ux
description: >-
  UI/UX governance. A build checklist applied while writing user-interface code,
  measurable accessibility floors from WCAG 2.2 AA, and a review pass that reports
  usability, accessibility, copy, and localization defects one line per finding,
  each labeled as seen in source or needing a rendered check.
---

# UX — Usability & Accessibility Governance

## Overview

`core.simplicity.sk`'s Non-Negotiables protect "accessibility basics" and nothing in the
framework says what they are. Agents writing UI code default to the patterns this skill
targets: a `div` with a click handler, a placeholder standing in for a label, an error that
says "Invalid input", a spinner with no failure state, colour as the only signal.

Concepts adapted from the *UI/UX Design Guide* (SixArm, ed. Joel Parker Henderson,
2024-01-01 edition): Jakob Nielsen's ten usability heuristics, the cognitive-load and
usability-friction recommendations, paper-cut bugs, dark patterns, microcopy, the alt-text,
ARIA, colour-blindness and screen-reader guidance, mobile-first, and the
internationalization/localization steps. Paraphrased, not copied: the source repo ships no
license file. The numeric floors are **not** from the guide (it gives none); they are WCAG 2.2
Level AA success criteria (W3C Recommendation, 2023-10-05), cited by number.

Deliberately not taken, and why:
- **Ideation and research methods** (focus groups, personas, diary studies, design
  charrettes, Thinking Hats, SCAMPER, Oblique Strategies, vision boards). They need real
  participants or are creative prompts; an agent performing them alone produces invented
  user evidence. Scope clarification already lives in `PLAN_BRAINSTORM`.
- **Modeling diagrams, DDD/BDD/TDD, MVC, ORM, data schema.** Software design, not UI;
  `core.architect.sk` and `core.testing.sk` own them.
- **North Star, BHAG, scorecards, books, quotations, idioms, aphorisms, portfolio advice.**
  Not actionable inside a code change.
- **AI personalization and emotion recognition.** Product features, not defects a review can
  find. The guide's one transferable point, that AI form fill waits for user confirmation, is
  kept under User Control below.
- **Split testing, heatmaps.** Need production traffic.

## Dependencies

- `core.security.sk` — R1 runs first; UI code still takes untrusted input
- `core.simplicity.sk` — native element before ARIA is its rung 4 ("native platform feature")
- `core.testing.sk` — runs accessibility tooling the project already has
- `core.self-healing.sk` — Response Credibility Protocol governs how findings are worded

---

## Build Checklist

Applied while writing or changing UI code, after R1 and the Simplicity Ladder. Each item is
checked against the code being written, not recited, and only for the elements you add or
change; an item that doesn't apply to them is skipped. A defect in untouched code: mention it
in one line, don't fix it.

1. **Native element first.** `<button>`, `<a href>`, `<label for>`, `<input type=email|tel|date>`,
   `<dialog>`, `<details>`, `<select>`. ARIA only when no native element does the job, and
   then the full pattern (role, state, keyboard), because a role without keyboard handling is
   worse than none. A clickable `div` is a defect.
2. **Every state exists.** Loading, empty, error, success, disabled. A fetch with a spinner
   and no error branch fails heuristic 1 (visibility of system status) the first time the
   network does.
3. **Errors say what happened and what to do**, in the user's words, next to the field that
   caused them, without clearing what the user typed. A bare code ("E1042") or "Something
   went wrong" alone fails heuristic 9.
4. **User control.** Destructive actions get confirm or undo. Multi-step flows (wizards) keep
   back and cancel. Anything filled in automatically, AI or autofill, is shown for confirmation
   before it is submitted.
5. **Keyboard.** Every action reachable by keyboard, focus visible, order follows reading
   order, no trap, a modal returns focus to its trigger on close. Shortcuts follow the
   platform's conventions (Ctrl/Cmd+Z undoes).
6. **Colour is never the only signal.** Status, required fields, errors and chart series also
   carry text, an icon or a shape. Contrast meets the floors below.
7. **Text alternatives.** Informative images get `alt` describing their purpose; decorative
   ones `alt=""`. Icon-only buttons get an accessible name.
8. **Microcopy.** The user's vocabulary, not the codebase's. One term per concept across the
   UI (heuristic 4). Buttons name the outcome ("Save changes", not "OK"). A placeholder is a
   hint, never the label.
9. **Cognitive load.** Fewer fields, sensible defaults, progressive disclosure for advanced
   options, options visible rather than remembered (heuristic 6). Correct `type`,
   `inputmode` and `autocomplete` on inputs.
10. **Mobile first.** Works at 320 CSS px wide without horizontal scrolling; touch targets
    meet the floor below.
11. **Localization-ready**, when the project has an i18n layer or targets more than one
    locale: no hard-coded user-facing strings, no sentences built by concatenation, dates,
    numbers and currency through the locale API (`Intl.*` or the platform equivalent), room
    for text expansion, logical CSS properties (`margin-inline-start`) where RTL is a target.
    A single-locale project with no i18n layer does not get one added unasked (R22).
12. **Motion** honours `prefers-reduced-motion`; nothing flashes more than three times a second.
13. **No dark patterns.** Misdirection, false urgency, forced continuity, hard-to-cancel
    flows, hidden costs, pre-ticked add-ons, contact-list spam. Built on request anyway → R25:
    say once, plainly, what it is.

### Measurable floors (WCAG 2.2 AA)

| SC | Requirement |
|---|---|
| 1.1.1 | Non-text content has a text alternative |
| 1.3.1 | Structure (headings, lists, labels, tables) is in markup, not only visual |
| 1.4.1 | Colour is not the only visual means of conveying information |
| 1.4.3 | Text contrast ≥ 4.5:1; large text (≥ 24px, or ≥ 18.66px bold) ≥ 3:1 |
| 1.4.10 | Content reflows at 320 CSS px without two-dimensional scrolling |
| 1.4.11 | UI components and meaningful graphics ≥ 3:1 against adjacent colours |
| 2.1.1 / 2.1.2 | All functionality operable by keyboard; no keyboard trap |
| 2.4.3 / 2.4.7 | Focus order preserves meaning; focus indicator is visible |
| 2.5.8 | Pointer targets ≥ 24 × 24 CSS px, or spaced so a 24px circle doesn't overlap a neighbour |
| 3.3.1 / 3.3.2 | Errors identified in text; inputs have labels or instructions |
| 4.1.2 | Every control exposes name, role, and state to assistive tech |
| 4.1.3 | Status messages announced without moving focus (`role="status"`, `aria-live`) |

Contrast is computed, not eyeballed: WCAG relative luminance of both colours,
`(L1 + 0.05) / (L2 + 0.05)`. Computable from literal colour values in source; when colours
come from runtime theming, the finding is `needs-render`.

---

## Commands

### UX_REVIEW

Review UI code for usability, accessibility, copy, and localization defects.

```
> OS_COMMAND UX_REVIEW [--target=<diff|branch|files>] [--focus=all|a11y|heuristics|copy|i18n]
```

**Procedure:**

1. Resolve the target — default `git diff` against the merge base of the current branch.
   No UI code in it → say so and stop.
2. Read the changed components. For a shared component, style or token a changed line
   uses, search for that one symbol and read its definition only: one level deep, at most
   10 extra files. A button that looks unlabeled may get its name from a wrapper. Still
   unresolved → `needs-render`.
3. Check against the Build Checklist and floors, filtered by `--focus`.
4. Emit one line per finding, at most 30 lines; fold repeats of one defect into one line
   with a count (`×12, e.g. L42`):
   `<file>:L<line>: <tag> [<evidence>] <problem>. <fix>.`
5. If the project already has a non-interactive accessibility command (eslint-plugin-jsx-a11y,
   pa11y-ci, an axe step in its tests), run it once on the changed files only, through
   `core.testing.sk`, and fold in the results on changed lines, labeled with the tool name.
   A tool that needs a running server or browser (Lighthouse, Playwright, Cypress) → don't
   start one; add it to the manual-check list. Never add one as a dependency during
   a review; propose it, and adding it is an R1 + `SECURITY_CHECK_DEPS` event.
6. Close with counts per tag, then the `needs-render` list as manual checks (keyboard-only
   pass, a screen reader — NVDA, VoiceOver or TalkBack — 200% zoom, 320px width). No
   findings → `No UI defects found in source.` and the manual-check list anyway.

**Tags:**

| Tag | Covers |
|---|---|
| `a11y:` | A WCAG floor, cited by SC number |
| `state:` | Missing loading, empty, error, success or disabled state |
| `control:` | No undo, cancel, confirm, or way back; auto-filled data submitted unseen |
| `copy:` | Jargon, inconsistent terms, vague labels, unhelpful error text |
| `load:` | Friction: needless fields or steps, recall over recognition, wrong input type |
| `i18n:` | Hard-coded strings, concatenated sentences, locale-blind formatting |
| `dark:` | A dark pattern, named |
| `paper-cut:` | Small inconsistency: misalignment, mixed type scale, missing click feedback |

**Evidence:** `static` (the defect is visible in source) or `needs-render` (depends on
computed layout, runtime theme, or real focus behaviour).

```
✅ web/Login.tsx:L42: a11y: [static] <div onClick> submits the form; no role, no key handler (2.1.1, 4.1.2). Use <button type="submit">.
✅ web/Login.tsx:L57: a11y: [static] #9a9a9a on #ffffff is 2.8:1 for 14px text (1.4.3 needs 4.5:1). #767676 gives 4.5:1.
✅ web/Orders.tsx:L18: state: [static] fetch has a loading spinner and no error branch. Render a retry message on reject.
✅ web/Checkout.tsx:L90: dark: [static] insurance add-on checkbox defaults to checked. Default unchecked.
✅ web/Menu.tsx:L12: a11y: [needs-render] focus order of the slide-out menu depends on CSS order. Tab through it.
❌ "The form could be more accessible and user-friendly. Consider improving the UX."
```

**Scope:** UI defects only. Security → `SECURITY_REVIEW_CHANGE`. Over-engineering →
`SIMPLIFY_REVIEW`. Logic bugs → a normal review pass. Visual taste (palette, spacing
preference, brand) is out of scope unless it breaks a heuristic or a floor. Reports
findings; applies nothing.

---

## Honesty Boundary

- **Never claim conformance.** "WCAG AA compliant" and "fully accessible" are claims about a
  whole rendered product tested with assistive technology. A source review can find failures;
  it cannot prove their absence. The close is the counted findings plus the manual-check
  list, never a conformance verdict.
- **Never invent users.** No made-up personas, interview quotes, or usability-test results
  presented as research. Heuristic findings are expert judgment and are worded as such; what
  real users would do is unknown until someone watches them.
- **`static` means seen.** A contrast ratio is computed from the actual values. A WCAG SC
  number is cited only when the finding meets that criterion's actual wording — when unsure,
  drop the number and keep the finding.

## Common Mistakes

1. **ARIA on top of a native element** (`<button role="button">`) or instead of one (`<div
   role="button">` with no key handler). Native first.
2. **Placeholder as label.** It disappears on input and is often below contrast.
3. **`aria-label` on non-interactive elements** to "make them accessible". Use visible text
   or structure.
4. **Fixing colour contrast and calling it accessible.** One floor out of twelve.
5. **Adding an accessibility overlay or library mid-review.** Report; propose; don't install.
6. **Localizing a project that never asked.** Checklist item 11 is conditional.

# Enhanced Workflow Skills: Style Extraction, Self-Refinement, and Cleanup

**Date:** 2026-02-24
**Status:** Approved
**Source:** User feedback on iterative quality and pattern enforcement

---

## Executive Summary

Three new skills that enhance the subagent-driven-development workflow with iterative refinement, personal coding style enforcement, and post-implementation cleanup.

**Key themes:**
1. **Code quality through iteration** - Self-critique loops before committing, not just after
2. **Pattern consistency** - Extract and enforce project-specific coding style
3. **Clean delivery** - Systematic sweep for dead code, test artifacts, and temp files

---

## Skill 1: codebase-style-extraction

### Problem

Superpowers enforces generic best practices (TDD, YAGNI, etc.) but does not learn or enforce project-specific patterns. Every codebase has its own conventions — naming, file organization, error handling, test patterns — and subagents ignore them because nothing tells them what they are.

### Solution

A skill with two modes:

**Extract mode** — Analyzes an existing codebase and produces a `STYLE.md` profile:
- Naming conventions (casing, prefixes, suffixes)
- File organization patterns (what goes where)
- Error handling style (throw vs return, error types, logging)
- Testing patterns (file naming, assertion style, setup/teardown)
- Import ordering and grouping
- Comment style (when and how)

**Enforce mode** — During implementation and review, checks proposed code against the style profile and flags deviations.

### Integration

- Extract runs once per project (or on demand to refresh)
- The resulting `STYLE.md` is loaded by the implementer subagent before writing code
- Both reviewer subagents (spec and code quality) check against it
- Referenced by `implementer-prompt.md`, `spec-reviewer-prompt.md`, and `code-quality-reviewer-prompt.md`

### Triggering Conditions

- User starts working on a project that has no `STYLE.md` yet
- User asks to analyze or update coding patterns
- Before first implementation task in a new codebase

---

## Skill 2: iterative-self-refinement

### Problem

The current subagent-driven-development flow has the implementer write code, do one self-review, then commit. One pass is not enough — code written on the first attempt is rarely the best version. Experienced developers naturally re-read and rewrite their code 2-3 times before considering it done.

### Solution

After writing code but before committing, the implementer runs a self-critique loop 2-3 times:

1. Review own code line by line against the task spec and style profile
2. Identify weaknesses — unnecessary complexity, missed edge cases, unclear naming
3. Rewrite the problematic parts
4. Repeat

**Each critique pass asks:**
- Does every line serve the spec? Remove what doesn't.
- Does it match the style profile (if one exists)?
- Is there a simpler way to express this?
- Are edge cases handled?
- Would I be embarrassed showing this to a senior reviewer?

**Exit condition:** After 2-3 passes, or when a pass produces no meaningful changes (whichever comes first). No infinite loops.

**Key constraint:** Critiques must be specific — "line 14 does X but should do Y" — not vague "looks good overall."

### Integration

- Plugs into `subagent-driven-development` between "implementer writes code" and "implementer commits"
- Referenced by `implementer-prompt.md`
- The existing single self-review step becomes a multi-pass self-review
- Reviewers then check the already-refined version

### Triggering Conditions

- Always active during subagent-driven-development implementation
- Part of the implementer's workflow, not a separate step the controller manages

---

## Skill 3: post-implementation-cleanup

### Problem

After implementation is complete, residual artifacts accumulate: unused imports, `console.log` statements, `.only` on tests, temporary files, dead code from abandoned approaches. The final code reviewer may catch some of these, but there is no systematic sweep.

### Solution

After all tasks are complete and the final code review passes, a cleanup subagent runs a systematic sweep of everything touched during implementation.

**The sweep covers:**
- **Dead code** — unused imports, unreferenced functions, variables assigned but never read
- **Test artifacts** — `console.log`, `debugger` statements, `.only` on tests, hardcoded test values that should be constants
- **Temporary files** — scratch files, temp configs, `.bak` files created during development
- **Dependency hygiene** — packages added but unused, packages used but not declared
- **Git hygiene** — files that shouldn't be tracked (`.env`, build artifacts, OS files)

**How it works:**
- Dispatches a cleanup subagent that examines all files changed in the branch (via `git diff` against the base branch)
- Subagent goes file by file, flags issues, proposes removals
- Each removal is verified — run tests after to confirm nothing broke
- Produces a summary of what was cleaned

**What it does NOT do:**
- Refactor working code for style preferences (that is the style skill's job during implementation)
- Touch files outside the branch's diff
- Delete anything without verifying tests still pass

### Integration

- Runs after the final code reviewer in subagent-driven-development
- Before `finishing-a-development-branch`
- Flow becomes: all tasks done → final review → cleanup sweep → finish branch

### Triggering Conditions

- All implementation tasks marked complete
- Final code review passed
- Before finishing the development branch

---

## Modified Existing Files

### subagent-driven-development/SKILL.md

Add cleanup step to the process flowchart between "Dispatch final code reviewer" and "Use superpowers:finishing-a-development-branch."

### subagent-driven-development/implementer-prompt.md

- Add self-refinement loop (2-3 critique passes before commit)
- Add style profile loading (read STYLE.md if it exists)

### subagent-driven-development/spec-reviewer-prompt.md

- Add style compliance check against STYLE.md

### subagent-driven-development/code-quality-reviewer-prompt.md

- Add style compliance check against STYLE.md

---

## New Files

```
skills/
  codebase-style-extraction/
    SKILL.md
  iterative-self-refinement/
    SKILL.md
  post-implementation-cleanup/
    SKILL.md
```

---

## Enhanced Workflow

```
brainstorm → plan → worktree → extract style (once per project)
                                      ↓
                             Per task in SDD:
                               implement (with style profile loaded)
                                      ↓
                               self-refine 2-3 passes
                                      ↓
                               commit
                                      ↓
                               spec review → code quality review
                                      ↓
                             All tasks done
                                      ↓
                             final review
                                      ↓
                             cleanup sweep
                                      ↓
                             finish branch
```

---

## Success Criteria

1. **Style extraction** produces a STYLE.md that accurately reflects the codebase's conventions, confirmed by the developer
2. **Self-refinement** produces measurably cleaner code — fewer issues found by reviewers compared to single-pass implementation
3. **Cleanup** catches artifacts that would otherwise ship — verified by comparing branch diff before and after cleanup
4. **All three skills follow superpowers conventions** — SKILL.md format, YAML frontmatter, testable with pressure scenarios

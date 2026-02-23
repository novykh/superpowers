---
name: post-implementation-cleanup
description: Use when all implementation tasks are complete and final review has passed, before finishing the development branch
---

# Post-Implementation Cleanup

## Overview

Systematic sweep of all files changed in the branch to remove dead code, test artifacts, temporary files, and dependency issues. Runs after final code review, before finishing-a-development-branch.

**Core principle:** Only remove what's clearly dead. When in doubt, leave it and note it.

**Announce at start:** "I'm using the post-implementation-cleanup skill to sweep for artifacts before finishing."

## When to Use

- All implementation tasks complete
- Final code review passed
- Before finishing the development branch

**NOT for:**
- Mid-implementation cleanup (that's refactoring)
- Style enforcement (use superpowers:codebase-style-extraction)
- Bug fixing (use superpowers:systematic-debugging)

## The Sweep

### 1. Get Changed Files

```bash
git diff --name-only <base-branch>...HEAD
```

This is your scope. Never touch files outside this list.

### 2. Check Each Changed File

For every file in the diff, check for:

- **Dead code:** unused imports, unreferenced functions/variables, commented-out code
- **Test artifacts:** `console.log`, `debugger`, `.only` on tests, `TODO`/`FIXME` from this branch, hardcoded test values that should be constants
- **Temporary files:** `.bak`, scratch files, temp configs

### 3. Check Project-Level

- **Dependency hygiene:** packages added but unused, packages used but not declared
- **Git hygiene:** files that shouldn't be tracked (`.env`, build artifacts, `.DS_Store`)

### 4. Fix and Verify

For each issue found: fix it, then run tests to verify nothing broke.

If a removal breaks tests, revert it immediately and note it in the report.

### 5. Commit Cleanup

Commit all cleanup changes as a single commit, separate from implementation work.

## Behavioral Rules

- Only touch files in the branch diff -- never touch files outside scope
- Run tests after EVERY removal to verify nothing broke
- Don't refactor working code -- cleanup removes artifacts, it doesn't improve style
- If a removal breaks tests, revert it and note it in the report
- Produce a summary of what was cleaned

## Report Format

```
Cleanup Summary:
- Removed: N unused imports across M files
- Removed: N console.log/debugger statements
- Removed: N temporary files
- Dependencies: [any changes]
- Tests: all passing after cleanup
```

## Integration

**Designed to be called by:**
- **superpowers:subagent-driven-development** -- after all tasks complete, before finishing branch
- **superpowers:executing-plans** -- after all batches complete

**Pairs with:**
- **superpowers:finishing-a-development-branch** -- cleanup runs before that skill
- **superpowers:codebase-style-extraction** -- style skill handles conventions, cleanup handles dead artifacts
